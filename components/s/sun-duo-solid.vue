<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gqr8eu--u.css';
import '../../css/e/eongcacdl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gqr8eu--u"/><path clip-rule="evenodd" class="eongcacdl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:sun-duo-solid" /></template>
