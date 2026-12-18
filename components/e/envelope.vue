<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mezt-pbjz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mezt-pbjz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:envelope" /></template>
