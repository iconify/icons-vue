<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p7w6p05oa.css';
import '../../css/g/gk6gwcc2y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p7w6p05oa"/><path class="gk6gwcc2y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pencil-edit-swoosh-duo-solid" /></template>
