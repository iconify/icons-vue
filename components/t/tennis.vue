<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/p/p8kx0lf9m.css';
import '../../css/a/a05lqgf3b.css';
import '../../css/a/ac9sdvb7u.css';
import '../../css/y/y0zgal99d.css';
import '../../css/h/hi5_brkvb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="p8kx0lf9m wm-shadow"/><path class="a05lqgf3b wm-shadow"/><path class="ac9sdvb7u"/><path class="y0zgal99d"/><path class="hi5_brkvb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:tennis" /></template>
