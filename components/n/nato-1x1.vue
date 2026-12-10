<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fs_wa9tld.css';
import '../../css/g/g60wc2s7n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="fs_wa9tld"/><path class="g60wc2s7n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:nato-1x1" /></template>
