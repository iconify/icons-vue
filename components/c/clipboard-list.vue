<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/i/i3g97zb1h.css';
import '../../css/f/fb9lh8yex.css';
import '../../css/a/a_y3ck9io.css';
import '../../css/r/ram9yjb3o.css';
import '../../css/h/h9qpsussm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="i3g97zb1h"/><path class="fb9lh8yex"/><path class="a_y3ck9io"/><path class="ram9yjb3o"/><path class="h9qpsussm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:clipboard-list" /></template>
