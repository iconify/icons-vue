<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dgc24dtqk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dgc24dtqk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:robot-user" /></template>
