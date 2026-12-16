<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f0ksxbcjg.css';
import '../../css/f/fa3ejgiac.css';
import '../../css/u/utegey_8u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f0ksxbcjg wm-k"/><path class="fa3ejgiac wm-k"/><path class="utegey_8u wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:hand-helping" /></template>
