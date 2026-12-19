<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sjq58sb3v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sjq58sb3v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:ideogram-dark" /></template>
