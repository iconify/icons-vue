<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c-mra93mf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c-mra93mf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:sonatypenexus" /></template>
