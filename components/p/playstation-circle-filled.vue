<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mboh_tbvs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mboh_tbvs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:playstation-circle-filled" /></template>
