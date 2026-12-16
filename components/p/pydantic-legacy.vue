<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jomr-ybjk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jomr-ybjk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:pydantic-legacy" /></template>
