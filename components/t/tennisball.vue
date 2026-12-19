<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s2d72gbtv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s2d72gbtv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:tennisball" /></template>
