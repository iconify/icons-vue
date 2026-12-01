<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dm4r8rqet.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dm4r8rqet"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:sphere-2-filled" /></template>
