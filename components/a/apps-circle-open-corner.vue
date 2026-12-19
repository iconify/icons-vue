<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v-0z7dm-n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v-0z7dm-n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:apps-circle-open-corner" /></template>
