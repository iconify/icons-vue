<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l4za8ujll.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l4za8ujll"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:camunda-logo-filled" /></template>
