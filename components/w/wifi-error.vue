<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lt-2qq44b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lt-2qq44b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:wifi-error" /></template>
