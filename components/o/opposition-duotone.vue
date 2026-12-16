<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wotj3rbnt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary wotj3rbnt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:opposition-duotone" /></template>
