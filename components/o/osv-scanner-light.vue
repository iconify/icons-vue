<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zpsytxbwm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="zpsytxbwm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:osv-scanner-light" /></template>
