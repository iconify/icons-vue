<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v0x1bifdq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v0x1bifdq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:izzyondroid" /></template>
