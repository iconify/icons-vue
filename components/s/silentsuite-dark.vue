<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ke_x7ubov.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ke_x7ubov"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:silentsuite-dark" /></template>
