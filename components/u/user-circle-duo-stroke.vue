<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/udgji8wla.css';
import '../../css/c/ckha3fbwo.css';
import '../../css/n/nhz35-byc.css';
import '../../css/z/zdsdvjzkp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="udgji8wla"/><path class="ckha3fbwo"/><path class="nhz35-byc"/><path clip-rule="evenodd" class="zdsdvjzkp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:user-circle-duo-stroke" /></template>
