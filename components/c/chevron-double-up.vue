<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uc4zjpbnq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uc4zjpbnq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-double-up" /></template>
