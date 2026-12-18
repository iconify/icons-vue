<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/q/q0nr0abiu.css';
import '../../css/k/ktp0lz51w.css';
import '../../css/y/yxeivzb0o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="q0nr0abiu"/><path class="ktp0lz51w"/><path class="yxeivzb0o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:location-pin-remove" /></template>
