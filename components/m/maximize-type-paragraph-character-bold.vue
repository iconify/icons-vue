<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uas-7gbrc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uas-7gbrc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:maximize-type-paragraph-character-bold" /></template>
