<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gkbyndbzv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gkbyndbzv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:klipper" /></template>
