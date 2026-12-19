<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/he11rlcpn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="he11rlcpn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:medal" /></template>
