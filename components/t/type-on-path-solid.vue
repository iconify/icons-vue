<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o0ofyo4ix.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o0ofyo4ix"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:type-on-path-solid" /></template>
