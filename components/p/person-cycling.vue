<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/m/mgtp8qbxk.css';
import '../../css/r/r4excibro.css';
import '../../css/q/qabgn-bjt.css';
import '../../css/i/i4sj-m8ar.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="mgtp8qbxk wm-shadow"/><path class="r4excibro wm-shadow"/><path class="qabgn-bjt"/><path class="i4sj-m8ar"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:person-cycling" /></template>
