<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vtyd-gbgh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vtyd-gbgh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:traffic-steering" /></template>
