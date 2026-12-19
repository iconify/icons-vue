<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bl8s9ob-f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bl8s9ob-f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:bell-ringing" /></template>
