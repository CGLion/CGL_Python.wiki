**cgl_pixel_utils.py** is a collection of pixel utility and rasterization functions:



**Compound type hint aliases:**

**Int2**:
Tuple[int, int]

**Float2**:
Tuple[float, float]

**List_Int**:
List[int]

**List_Int2**:
List[Tuple[int, int]]

**List_List_Int**:
List[List[int]]


**Funtions:**

**cgl_fill_int_range**(begin: int, end: int, ends: bool = True) -> List_Int:

    Returns a list of all integers in the range: begin - end regardless of direction.
    param begin: int - range start number
    param end: int - range end number
    param ends: bool - when true the list will contain the begin and end numbers
    return: List[int]


**cgl_det**(p0: Int2, p1: Int2, p2: Int2) -> int:

    Returns the determinant value of a 3X3 matrix containing the supplied 2D points (considering 1 as the Z component)
    :param p0: Tuple[int, int]
    :param p1: Tuple[int, int]
    :param p2: Tuple[int, int]
    :return: intTuple[int, int]


**cgl_get_pixel_from_uv**(u: float, v: float, w: int, h: int) -> Int2:

    Returns an Tuple containing 2D integer coordinates
    of the pixel corresponding to the supplied UV coordinates and image width and height in pixels.
    The supplied u and v arguments are clamped to a 0.0 - 1.0 range.
    :param u: float - [0.0 - 1.0] - Supplied U coordinate
    :param v: float - [0.0 - 1.0] - Supplied V coordinate
    :param w: int - The image width in pixels
    :param h: int - The image height in pixels
    :return: tuple[int, int]


**cgl_get_pixel_uv**(x: int, y: int, w: int, h: int) -> Float2:

    Return a tuple containing floats representing UV coordinates of the center of the supplied pixel.
    :param x: int - the pixel x coordinate
    :param y: int - the pixel y coordinate
    :param w: int - The image width
    :param h: int - The image Height
    :return: tuple[float, float]


**cgl_line_raster_pixels**(p0: Int2, p1: Int2) -> List_Int2:

    Returns a list of integer tuples
    representing 2D coordinated of the pixels plotting a line from point 0 to point 1
    as defined by the supplied p0, p1 integer tuple arguments.
    This function is based on the Bresenham line algorithm as it's explained in wikipedia:
    https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm
    And is expended to handle the cases where teh line slope is larger than 1 i.e delta Y is larger than delta X,
    and also cases where the the line is drawn "backwards" for a large X or Y to a small X or Y.
    :param p0: tuple[int, int] - the x,y coordinate of point 0
    :param p1: tuple[int, int] - the x,y coordinate of point 1
    :return: list[tuple[int, int]]


**cgl_get_triangle_lines_raster_pixels**(p0: Int2,
                                         p1: Int2,
                                         p2: Int2) -> List_Int2:

    Returns a list of tuples representing the raster pixels of the contour of triangle p0, p1, p2
    :param p0: tuple[int, int] - integer x, y coordinates of pixel 0 of the triangle
    :param p1: tuple[int, int] - integer x, y coordinates of pixel 1 of the triangle
    :param p2: tuple[int, int] - integer x, y coordinates of pixel 2 of the triangle
    :return: list[tuple[int, int]]


**cgl_get_triangle_raster_pixels**(p0: Int2,
                                   p1: Int2,
                                   p2: Int2,
                                   lines: bool = True) -> List_Int2:

    Returns a list of tuples representing the raster pixels of the filled area of triangle p0, p1, p2 (without contours)
    :param p0: tuple[int, int] - integer x, y coordinates of pixel 0 of the triangle
    :param p1: tuple[int, int] - integer x, y coordinates of pixel 1 of the triangle
    :param p2: tuple[int, int] - integer x, y coordinates of pixel 2 of the triangle
    :param lines: bool - when True, the output list will include the triangle contours
    :return: list[tuple[int, int]]


**cgl_get_pixel_plot_string**(canvas_corner_a: Int2,
                              canvas_corner_b: Int2,
                              pixels: List_Int2,
                              blank: str = "0",
                              plot: str = " ") -> str:

    Returns a string rendering of the supplied canvas coordinated and pixel list.
    Intended to output a graphic raster of ascii chars in an output console
    :param canvas_corner_a: tuple[int, int] - coordinates of canvas first corner
    :param canvas_corner_b: tuple[int, int] - coordinates of canvas second corner
    :param pixels: list[tuple[int, int]] - pixels coordinates to be drawn
    :param blank: str - The char that will be drawn as blank canvas
    :param plot: str - The char that will be drawn as pixel
    :return: str