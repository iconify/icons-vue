<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s8th-6bgo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s8th-6bgo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:face-id-off" /></template>
