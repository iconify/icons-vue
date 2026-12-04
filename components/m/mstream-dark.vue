<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ny94hfbsg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ny94hfbsg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:mstream-dark" /></template>
