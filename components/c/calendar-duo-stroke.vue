<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z3fp2aciv.css';
import '../../css/e/e7ksoccgz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z3fp2aciv"/><path class="e7ksoccgz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:calendar-duo-stroke" /></template>
