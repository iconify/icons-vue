<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/po3v5bb-i.css';
import '../../css/p/pn1hbltyw.css';
import '../../css/z/zlf7r1kic.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="po3v5bb-i"/><path class="pn1hbltyw"/><path class="zlf7r1kic"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:copy-squares-filled" /></template>
