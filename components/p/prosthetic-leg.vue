<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bmxn5cc6u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bmxn5cc6u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:prosthetic-leg" /></template>
