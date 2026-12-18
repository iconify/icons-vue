<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lo62dmb_o.css';
import '../../css/v/vxfk40brn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lo62dmb_o"/><path class="vxfk40brn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:shield-check-contrast" /></template>
