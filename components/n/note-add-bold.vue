<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/aj72ruwua.css';
import '../../css/v/v8_eyvo5v.css';
import '../../css/r/rioo4kb8v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="aj72ruwua"/><path class="v8_eyvo5v"/><path class="rioo4kb8v"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:note-add-bold" /></template>
