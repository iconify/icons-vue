<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/es-mvugez.css';
import '../../css/c/c_rwv6oiv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="es-mvugez"/><path class="c_rwv6oiv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:atlassian-statuspage" /></template>
