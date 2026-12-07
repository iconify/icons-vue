<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eyzh3pbrn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="eyzh3pbrn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:atlas-ourplace-dark" /></template>
