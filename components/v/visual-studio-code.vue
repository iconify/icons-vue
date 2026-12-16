<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xc62nub8y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xc62nub8y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:visual-studio-code" /></template>
