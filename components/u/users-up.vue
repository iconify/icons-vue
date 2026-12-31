<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hcs-0w6xi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hcs-0w6xi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:users-up" /></template>
