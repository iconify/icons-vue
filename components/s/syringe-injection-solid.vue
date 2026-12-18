<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oi5d4o_ho.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oi5d4o_ho"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:syringe-injection-solid" /></template>
