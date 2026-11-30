<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d0bior0ns.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d0bior0ns"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:scala-logo-filled" /></template>
