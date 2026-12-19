<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qclst8bws.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qclst8bws"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-up-left-down-right" /></template>
