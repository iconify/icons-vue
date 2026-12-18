<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hvrjvvryw.css';
import '../../css/g/g58jcsbws.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hvrjvvryw"/><path clip-rule="evenodd" class="g58jcsbws"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:github-duo-stroke" /></template>
