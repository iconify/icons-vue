<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yek41ib1b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="yek41ib1b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:citrix-light" /></template>
