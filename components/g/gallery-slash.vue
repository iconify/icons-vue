<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lj26c58rn.css';
import '../../css/m/midc-0aem.css';
import '../../css/m/m-nm2gfcl.css';
import '../../css/r/rsrhfac5n.css';
import '../../css/i/ihn70_-ci.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lj26c58rn"/><path class="midc-0aem"/><path class="m-nm2gfcl"/><path class="rsrhfac5n"/><path class="ihn70_-ci"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:gallery-slash" /></template>
