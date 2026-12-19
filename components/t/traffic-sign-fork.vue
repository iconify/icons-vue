<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qq74lbb6w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qq74lbb6w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:traffic-sign-fork" /></template>
