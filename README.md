#include <stdio.h>
#include <stdlib.h>

int main() {
    FILE *in, *out;
    unsigned char header[54], colorTable[1024];
    int width, height, bitDepth, i;

    in = fopen("input.bmp", "rb");
    out = fopen("output.bmp", "wb");

    fread(header, sizeof(unsigned char), 54, in); // BMP header
    fwrite(header, sizeof(unsigned char), 54, out);

    width = *(int*)&header[18];
    height = *(int*)&header[22];
    bitDepth = *(int*)&header[28];

    unsigned char buffer[width * height];

    if (bitDepth <= 8) {
        fread(colorTable, sizeof(unsigned char), 1024, in);
        fwrite(colorTable, sizeof(unsigned char), 1024, out);
    }

    fread(buffer, sizeof(unsigned char), width * height, in);

    // Invert grayscale values
    for (i = 0; i < width * height; i++)
        buffer[i] = 255 - buffer[i];

    fwrite(buffer, sizeof(unsigned char), width * height, out);

    fclose(in);
    fclose(out);

    printf("Image processing complete. See output.bmp.\n");
    return 0;
}
