<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uqaulybup.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uqaulybup"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-circle-2-text" /></template>
