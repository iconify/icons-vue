<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/em_q6cb_u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="em_q6cb_u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ddos-protected-ip" /></template>
