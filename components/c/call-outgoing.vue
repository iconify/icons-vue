<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sngrn_w6f.css';
import '../../css/s/szvn2jd1u.css';
import '../../css/n/n97d7xeyd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sngrn_w6f"/><path class="szvn2jd1u"/><path class="n97d7xeyd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:call-outgoing" /></template>
