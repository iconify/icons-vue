<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wyl5spb5b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="wyl5spb5b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:tanium" /></template>
