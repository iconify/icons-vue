<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n_ak6fb-c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="n_ak6fb-c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:octo-fiesta-light" /></template>
