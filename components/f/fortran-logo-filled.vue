<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jsi_z4byl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jsi_z4byl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:fortran-logo-filled" /></template>
