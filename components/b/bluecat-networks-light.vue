<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yz9ovpb_c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="yz9ovpb_c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:bluecat-networks-light" /></template>
