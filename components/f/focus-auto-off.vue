<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lkh0k_bid.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lkh0k_bid"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:focus-auto-off" /></template>
