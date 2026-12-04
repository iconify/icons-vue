<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vif3adl3g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="vif3adl3g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:mstream-light" /></template>
