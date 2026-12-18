<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yu6yf050v.css';
import '../../css/g/gvng5y68v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yu6yf050v"/><path class="gvng5y68v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:medical-cross-contrast" /></template>
