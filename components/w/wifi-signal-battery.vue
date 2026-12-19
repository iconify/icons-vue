<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qsuv19grq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qsuv19grq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:wifi-signal-battery" /></template>
