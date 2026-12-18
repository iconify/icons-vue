<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w7fe5objv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w7fe5objv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-left" /></template>
