    # Collection of test-case materials. 
    # 
    # Fully tests for full support of the MTL format standard as defined at:
    # http://paulbourke.net/dataformats/mtl/
    # 
    # It also tests for handling of non-uniform spacing/newlines as each
    # OBJ writer seems to have it's own special quirks.
    #
    # In addition to all standard statements, also includes non-standard
    # but widely used statements (such as emissive reflectivity).
    #
    # Created by: Steven T Sell
    # Created for: https://www.github.com/ssell/OBJParser

    # ------------------------------------------------------------------------
    # ----- Material 1
    # ------------------------------------------------------------------------
    #
    # Very basic material that supports all of the standard statements with 
    # their most common (and simplest) variants.
    #
    #     - RGB Reflectivity
    #         - Ambient
    #         - Diffuse
    #         - Specular
    #         - Transmission Filter
    #     - Illumination
    #     - Dissolve (no halo)
    #     - Specular Exponent
    #     - Sharpness
    #     - Optical Density
    #     - Texture Maps (no optional flags)
    #         - Ambient
    #         - Diffuse
    #         - Specular
    #         - Specular Exponent
    #         - Dissolve
    #         - Displacement
    #         - Decal
    #         - Bump
    #     - Reflection Map
    #         - Sphere
    #
    # ------------------------------------------------------------------------

    newmtl material1
    Ka 0.0 0.1 0.2
    Kd 0.3 0.4 0.5
    Ks 0.6 0.7 0.8
    Tf 0.9 1.0 0.9
    illum 5
    d 0.5
    Ns 8.0
    sharpness 55
    Ni 1.5
    map_Ka ambient.png
    map_Kd diffuse.bmp
    map_Ks specular.tga
    map_Ns specularExponent.png
    map_d dissolve.png
    disp displacement.png
    decal decal.png
    bump bump.png
    refl -type sphere refl.png

    # ------------------------------------------------------------------------
    # ----- Material 2
    # ------------------------------------------------------------------------
    #
    # Tests alternate forms of reflectivity statements. Also adds empty lines.
    #
    #     - XYZ Reflectivity
    #         - Ambient
    #         - Diffuse
    #         - Specular
    #         - Transmission Filter
    #     - Dissolve (halo)
    #
    # ------------------------------------------------------------------------

    newmtl material2

    Ka xyz 0.1 0.2 0.3
    Kd xyz 0.4 0.5 0.6

    Ks xyz 0.1 0.2 0.3
    Tf xyz 0.9 0.8 0.7


    d -halo 0.8

    # ------------------------------------------------------------------------
    # ----- Material 3
    # ------------------------------------------------------------------------
    #
    # Tests alternate forms of reflectivity statements. Also adds whitespace
    # to the beginning and end of certain statements.
    #
    #     - Spectral Reflectivity
    #         - Ambient
    #         - Diffuse
    #         - Specular
    #         - Transmission Filter
    #
    # ------------------------------------------------------------------------

    newmtl material3

     Ka spectral ambient.rfl
     Kd spectral diffuse.rfl   

         Ks spectral specular.rfl 1.45
    Tf spectral tf.rfl 0.5 

    # ------------------------------------------------------------------------
    # ----- Material 4
    # ------------------------------------------------------------------------
    #
    # Same statement set as Material 1 but alters the ordering, whitespace, etc.
    #
    # ------------------------------------------------------------------------

    newmtl material4

     map_Ns specularExponent.png
     Ka 0.0 0.1 0.2
        refl -type sphere refl.png   
        Tf 0.9 1.0 0.9 
     illum 5 

     d 0.5 
    Ns 8.0    
    Ni 1.5
    decal decal.png                    # Do you support inline comments?
     bump bump.png                     # Kd xyz 0.1 0.2 0.3
    Ks 0.6 0.7 0.8  

      map_Ka ambient.png
      map_Kd diffuse.bmp  
     map_Ks specular.tga
    map_d dissolve.png

    sharpness 55
     disp displacement.png
      Kd 0.3 0.4 0.5

    # ------------------------------------------------------------------------
    # ----- Material 5
    # ------------------------------------------------------------------------
    #
    # Tests optional texture map flags. All flags used and turned on.
    # 
    # ------------------------------------------------------------------------

    newmtl material5

    map_Ka -blendu on -blendv on -cc on -clamp on -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 ambient.png
    map_Kd -blendu on -blendv on -cc on -clamp on -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 diffuse.png
    map_Ks -blendu on -blendv on -cc on -clamp on -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 specular.png
    map_Ns -blendu on -blendv on -cc on -clamp on -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 specExp.png
    disp -blendu on -blendv on -cc on -clamp on -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 disp.png
    decal -blendu on -blendv on -cc on -clamp on -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 decal.png
    bump -blendu on -blendv on -cc on -clamp on -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 bump.png
    refl -type sphere -blendu on -blendv on -cc on -clamp on -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 sphere.png

    # ------------------------------------------------------------------------
    # ----- Material 6
    # ------------------------------------------------------------------------
    #
    # Tests optional texture map flags. All flags used and turned off.
    # 
    # ------------------------------------------------------------------------

    newmtl material6

    map_Ka -blendu off -blendv off -cc off -clamp off -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 ambient.png
    map_Kd -blendu off -blendv off -cc off -clamp off -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 diffuse.png
    map_Ks -blendu off -blendv off -cc off -clamp off -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 specular.png
    map_Ns -blendu off -blendv off -cc off -clamp off -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 specExp.png
    disp -blendu off -blendv off -cc off -clamp off -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 disp.png
    decal -blendu off -blendv off -cc off -clamp off -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 decal.png
    bump -blendu off -blendv off -cc off -clamp off -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 bump.png
    refl -type sphere -blendu off -blendv off -cc off -clamp off -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 sphere.png

    # ------------------------------------------------------------------------
    # ----- Material 7
    # ------------------------------------------------------------------------
    #
    # Tests optional texture map flags. Changes up flag order.
    # 
    # ------------------------------------------------------------------------

    newmtl material7

    map_Ka -s 0.5 0.5 0.5 -blendv on -texres 256 -cc on -clamp on -mm 2.0 3.0 -o 1.0 2.0 3.0 -blendu on -t 1.0 2.0 3.0 ambient.png

    # ------------------------------------------------------------------------
    # ----- Material 8
    # ------------------------------------------------------------------------
    #
    # Tests imfchan on scalar texture maps (specular exponent, displacement, decal)
    # 
    # ------------------------------------------------------------------------

    newmtl material8

    map_Ns -imfchan r specularExponent.png
    disp -imfchan l displacement.png
    decal -imfchan m decal.png
    bump -imfchan z bump.png

    # ------------------------------------------------------------------------
    # ----- Material 9/10/11
    # ------------------------------------------------------------------------
    #
    # Tests for emissive statement support.
    #
    # While emissive is not part of the offical MTL format, it is widely used by 
    # OBJ writers (both commerical and open-source), and should thus be supported.
    # 
    # ------------------------------------------------------------------------

    newmtl material9
    Ke 1.0 0.5 0.0
    map_Ke emissive.png

    newmtl material10
    Ke xyz 1.0 0.5 0.0
    map_Ke -blendu on -blendv on -cc on -clamp on -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 emissive.png

    newmtl material11
    Ke spectal emissive.rfl 5
    map_Ke -blendu off -blendv off -cc off -clamp off -mm 2.0 3.0 -o 1.0 2.0 3.0 -s 0.5 0.5 0.5 -t 1.0 2.0 3.0 -texres 256 emissive.png

    # ------------------------------------------------------------------------
    # ----- Material 12
    # ------------------------------------------------------------------------
    #
    # Tests for reflection cube support (sphere tested in previous materials).
    #
    # ------------------------------------------------------------------------

    newmtl material12

    refl -type cube_top -blendu on -blendv off -cc on -clamp off cubetop.png
    refl -type cube_bottom -o 0.0 1.0 2.0 cubebottom.png
    refl -type cube_front -s 1.0 2.0 3.0 -cc off cubefront.png
    refl -type cube_back cubeback.png
    refl -type cube_left -mm 2.0 3.0 -t 5.0 4.0 3.0 cubeleft.png
    refl -type cube_right -texres 256 cuberight.png
