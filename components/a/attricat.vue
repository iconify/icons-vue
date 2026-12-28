<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xi-5pob7p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="xi-5pob7p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:attricat" /></template>
