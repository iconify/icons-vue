<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rh2f-3b7v.css';
import '../../css/x/xs0kat2si.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rh2f-3b7v"/><path class="xs0kat2si"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pinterest-duo-stroke" /></template>
