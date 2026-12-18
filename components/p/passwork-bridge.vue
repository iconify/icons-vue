<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o1untr7ko.css';
import '../../css/p/pn74_ebvi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<rect class="o1untr7ko"/><path class="pn74_ebvi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:passwork-bridge" /></template>
