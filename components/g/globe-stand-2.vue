<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f4pozrbsr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f4pozrbsr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:globe-stand-2" /></template>
