<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hjpv8bcvy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hjpv8bcvy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:coding-ninjas-logo" /></template>
