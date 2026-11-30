<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dhhr_f2gu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dhhr_f2gu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:prek-logo-filled" /></template>
