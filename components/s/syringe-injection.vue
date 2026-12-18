<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ei2k4dbfm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ei2k4dbfm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:syringe-injection" /></template>
