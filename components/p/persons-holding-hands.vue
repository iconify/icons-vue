<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h4u3tekvp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h4u3tekvp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:persons-holding-hands" /></template>
