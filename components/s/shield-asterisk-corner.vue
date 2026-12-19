<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xxq4hbwpt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xxq4hbwpt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-asterisk-corner" /></template>
