<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/p1_62jb5l.css';
import '../../css/x/xzh-adceq.css';
import '../../css/i/ihtetgbui.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p1_62jb5l"/><path class="xzh-adceq"/><path class="ihtetgbui"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:video" /></template>
