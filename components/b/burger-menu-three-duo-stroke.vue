<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lvyfixbeb.css';
import '../../css/n/nqj0cfj9h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lvyfixbeb"/><path class="nqj0cfj9h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:burger-menu-three-duo-stroke" /></template>
