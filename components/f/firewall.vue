<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/flbrdmblu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="flbrdmblu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:firewall" /></template>
