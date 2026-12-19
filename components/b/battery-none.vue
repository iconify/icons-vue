<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j-im-d9mn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j-im-d9mn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:battery-none" /></template>
