<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kab_gpbcd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="kab_gpbcd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:tibber-light" /></template>
