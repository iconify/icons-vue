<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r7kr0gb4s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r7kr0gb4s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:vector-line-solid" /></template>
