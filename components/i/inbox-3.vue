<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/ms__krbep.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ms__krbep"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:inbox-3" /></template>
