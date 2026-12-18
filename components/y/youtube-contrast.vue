<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hzywp2bbn.css';
import '../../css/e/egk5eo9fd.css';
import '../../css/v/v6oy_kb6c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hzywp2bbn"/><path class="egk5eo9fd"/><path class="v6oy_kb6c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:youtube-contrast" /></template>
