<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/l/lrrigck8e.css';
import '../../css/n/nir1j8z8o.css';
import '../../css/b/bkl48cc0o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="lrrigck8e"/><path class="nir1j8z8o"/><path class="bkl48cc0o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:ethereum-classic-etc" /></template>
