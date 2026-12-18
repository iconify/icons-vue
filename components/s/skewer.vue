<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nvab52wos.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nvab52wos"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:skewer" /></template>
