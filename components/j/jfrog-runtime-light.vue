<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m8sc5rj2s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="m8sc5rj2s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jfrog-runtime-light" /></template>
