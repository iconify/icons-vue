<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/om0162bwa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="om0162bwa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:audicle-dark" /></template>
