<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jcolrdl_j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jcolrdl_j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:elephant" /></template>
