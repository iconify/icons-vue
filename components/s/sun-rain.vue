<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g-hnjv2vw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g-hnjv2vw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:sun-rain" /></template>
