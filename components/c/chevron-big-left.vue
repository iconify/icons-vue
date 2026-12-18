<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o-bmubqku.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o-bmubqku"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-big-left" /></template>
