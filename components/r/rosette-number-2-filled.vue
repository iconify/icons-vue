<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dp1_9qw9n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dp1_9qw9n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:rosette-number-2-filled" /></template>
