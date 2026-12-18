<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eiw3d7b3n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eiw3d7b3n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:clipboard-check" /></template>
