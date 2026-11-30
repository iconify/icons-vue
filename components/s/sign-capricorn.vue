<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/emuaaxbnk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="emuaaxbnk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:sign-capricorn" /></template>
