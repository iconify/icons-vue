<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/r5xshmk3d.css';
import '../../css/b/baji9pdkw.css';
import '../../css/l/lwdt7zb5f.css';
import '../../css/g/gs-dve-7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="r5xshmk3d"/><path class="baji9pdkw"/><path class="r5xshmk3d"/><path class="baji9pdkw"/><path class="lwdt7zb5f"/><path class="gs-dve-7u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:align-horizontal-distribute-start-duotone" /></template>
