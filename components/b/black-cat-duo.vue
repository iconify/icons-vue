<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bry9-jg7a.css';
import '../../css/s/st5t-webl.css';
import '../../css/a/a0_vv71ul.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="bry9-jg7a"/><path class="st5t-webl wm-a"/><path class="a0_vv71ul"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:black-cat-duo" /></template>
