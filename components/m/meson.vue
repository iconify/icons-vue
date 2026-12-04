<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/orl2yaceo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="orl2yaceo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:meson" /></template>
