<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b3_gb9avd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b3_gb9avd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:battery-charging" /></template>
