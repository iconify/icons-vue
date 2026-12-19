<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wy8fznbpd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wy8fznbpd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:unlimited-twotone" /></template>
