<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e-ufabc4p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e-ufabc4p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:pushpin" /></template>
