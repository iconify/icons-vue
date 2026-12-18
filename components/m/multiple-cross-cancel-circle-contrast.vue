<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/isofzsbvg.css';
import '../../css/j/jklh8gmqp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="isofzsbvg"/><path class="jklh8gmqp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:multiple-cross-cancel-circle-contrast" /></template>
