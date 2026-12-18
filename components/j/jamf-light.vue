<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pf6r5_bbe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="pf6r5_bbe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:jamf-light" /></template>
