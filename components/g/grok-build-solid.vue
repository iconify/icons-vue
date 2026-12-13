<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ur6zr2z3c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ur6zr2z3c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:grok-build-solid" /></template>
