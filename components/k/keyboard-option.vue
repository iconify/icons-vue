<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c0cbgc7ef.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c0cbgc7ef"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:keyboard-option" /></template>
