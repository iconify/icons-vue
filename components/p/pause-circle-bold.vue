<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x6hkx7bib.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x6hkx7bib"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:pause-circle-bold" /></template>
