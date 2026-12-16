<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/h/hbepn3mdc.css';
import '../../css/m/mj7spjpcq.css';
import '../../css/p/pyuoz4b4d.css';
import '../../css/s/sxf0jm3ng.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="hbepn3mdc wm-shadow"/><path class="mj7spjpcq wm-shadow"/><path class="pyuoz4b4d"/><path class="sxf0jm3ng"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:football" /></template>
