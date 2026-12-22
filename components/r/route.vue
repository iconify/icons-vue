<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/u/uee4f6byn.css';
import '../../css/m/m93ufpblb.css';
import '../../css/n/n9mhfacyt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="uee4f6byn"/><path class="m93ufpblb"/><path class="n9mhfacyt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:route" /></template>
