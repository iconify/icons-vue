<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lsf4b_bnt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="lsf4b_bnt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jfrog-runtime-dark" /></template>
